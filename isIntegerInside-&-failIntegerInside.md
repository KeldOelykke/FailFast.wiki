[IntegerInsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/integers/IntegerInsideTest.java):


	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailNoMessage() {
		int valueA = 123;
		int valueMin = 122;
		int valueMax = 124;
		try
		{
			if(checker.isIntegerInside(this, valueA, valueMin, valueMax))
			{
				failer.failIntegerInside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailMessage() {
		int valueA = 123;
		int valueMin = 124;
		int valueMax = 122;
		try
		{
			if(checker.isIntegerInside(this, valueA, valueMin, valueMax))
			{
				failer.failIntegerInside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testComparableInsideNoFail() {
		int valueA = 1241;
		int valueMin = 123;
		int valueMax = 124;
		if(checker.isIntegerInside(this, valueA, valueMin, valueMax))
		{
			failer.failIntegerInside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailComparableMin() {
		int valueA = Integer.MIN_VALUE;
		int valueMin = valueA;
		int valueMax = valueA;
		try
		{
			if(checker.isIntegerInside(this, valueA, valueMin, valueMax))
			{
				failer.failIntegerInside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailComparableMax() {
		int valueA = Integer.MAX_VALUE;
		int valueMin = valueA;
		int valueMax = valueA;
		try
		{
			if(checker.isIntegerInside(this, valueA, valueMin, valueMax))
			{
				failer.failIntegerInside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testIntegerInsideFailMinusZeroVsZero() {
		int valueA = -0;
		int valueMin = 0;
		int valueMax = 0;
		try
		{
			if(checker.isIntegerInside(this, valueA, valueMin, valueMax))
			{
				failer.failIntegerInside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;
		}
	}

***

*IntegerInsideTest.testComparableInsideFailNoMessage: Integer 'valueA'(123) is inside Integer range [122;124].*

*IntegerInsideTest.testComparableInsideFailComparableMax: Integer 'valueA'(2147483647) is inside Integer range [2147483647;2147483647]. Extra info goes here.*

*IntegerInsideTest.testComparableInsideFailComparableMin: Integer 'valueA'(-2147483648) is inside Integer range [-2147483648;-2147483648].*

*IntegerInsideTest.testIntegerInsideFailMinusZeroVsZero: Integer 'valueA'(0) is inside Integer range [0;0]. Extra info goes here.*

*IntegerInsideTest.testComparableInsideFailMessage: Integer 'valueA'(123) is inside Integer range [124;122]. Extra info goes here.*