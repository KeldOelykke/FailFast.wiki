[ShortOutsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortOutsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailNoMessage() {
		short valueA = 121;
		short valueMin = 122;
		short valueMax = 123;
		try
		{
			if(checker.isShortOutside(this, valueA, valueMin, valueMax))
			{
				failer.failShortOutside(this, "valueA");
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
	public void testComparableOutsideFailMessage() {
		short valueA = 122;
		short valueMin = 124;
		short valueMax = 123;
		try
		{
			if(checker.isShortOutside(this, valueA, valueMin, valueMax))
			{
				failer.failShortOutside(this, "valueA", "Extra info goes here");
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
	public void testComparableOutsideNoFail() {
		short valueA = 123;
		short valueMin = 123;
		short valueMax = 124;
		if(checker.isShortOutside(this, valueA, valueMin, valueMax))
		{
			failer.failShortOutside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailComparableMin() {
		short valueA = Short.MIN_VALUE;
		short valueMin = (Short.MIN_VALUE + 1);
		short valueMax = Short.MAX_VALUE;
		try
		{
			if(checker.isShortOutside(this, valueA, valueMin, valueMax))
			{
				failer.failShortOutside(this, "valueA");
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
	public void testComparableOutsideFailComparableMax() {
		short valueA = Short.MAX_VALUE;
		short valueMin = Short.MIN_VALUE;
		short valueMax = (Short.MAX_VALUE - 1);
		try
		{
			if(checker.isShortOutside(this, valueA, valueMin, valueMax))
			{
				failer.failShortOutside(this, "valueA", "Extra info goes here");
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
	public void testShortOutsideFailMinusZeroVsZero() {
		short valueA = (0 + 1);
		short valueMin = 0;
		short valueMax = 0;
		try
		{
			if(checker.isShortOutside(this, valueA, valueMin, valueMax))
			{
				failer.failShortOutside(this, "valueA", "Extra info goes here");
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

*ShortOutsideTest.testShortOutsideFailMinusZeroVsZero: Short 'valueA'(1) is outside Short range [0;0]. Extra info goes here.*

*ShortOutsideTest.testComparableOutsideFailMessage: Short 'valueA'(122) is outside Short range [124;123]. Extra info goes here.*

*ShortOutsideTest.testComparableOutsideFailComparableMax: Short 'valueA'(32767) is outside Short range [-32768;32766]. Extra info goes here.*

*ShortOutsideTest.testComparableOutsideFailComparableMin: Short 'valueA'(-32768) is outside Short range [-32767;32767].*

*ShortOutsideTest.testComparableOutsideFailNoMessage: Short 'valueA'(121) is outside Short range [122;123].*