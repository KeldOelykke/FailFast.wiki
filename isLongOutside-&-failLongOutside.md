[LongOutsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/longs/LongOutsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailNoMessage() {
		long valueA = 121;
		long valueMin = 122;
		long valueMax = 123;
		try
		{
			if(checker.isLongOutside(this, valueA, valueMin, valueMax))
			{
				failer.failLongOutside(this, "valueA");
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
		long valueA = 122;
		long valueMin = 124;
		long valueMax = 123;
		try
		{
			if(checker.isLongOutside(this, valueA, valueMin, valueMax))
			{
				failer.failLongOutside(this, "valueA", "Extra info goes here");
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
		long valueA = 123;
		long valueMin = 123;
		long valueMax = 124;
		if(checker.isLongOutside(this, valueA, valueMin, valueMax))
		{
			failer.failLongOutside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableOutsideFailComparableMin() {
		long valueA = Long.MIN_VALUE;
		long valueMin = (Long.MIN_VALUE + 1);
		long valueMax = Long.MAX_VALUE;
		try
		{
			if(checker.isLongOutside(this, valueA, valueMin, valueMax))
			{
				failer.failLongOutside(this, "valueA");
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
		long valueA = Long.MAX_VALUE;
		long valueMin = Long.MIN_VALUE;
		long valueMax = (Long.MAX_VALUE - 1);
		try
		{
			if(checker.isLongOutside(this, valueA, valueMin, valueMax))
			{
				failer.failLongOutside(this, "valueA", "Extra info goes here");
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
	public void testLongOutsideFailMinusZeroVsZero() {
		long valueA = (0 + 1);
		long valueMin = 0;
		long valueMax = 0;
		try
		{
			if(checker.isLongOutside(this, valueA, valueMin, valueMax))
			{
				failer.failLongOutside(this, "valueA", "Extra info goes here");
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

*LongOutsideTest.testComparableOutsideFailMessage: Long 'valueA'(122) is outside Long range [124;123]. Extra info goes here.*

*LongOutsideTest.testComparableOutsideFailComparableMax: Long 'valueA'(9223372036854775807) is outside Long range [-9223372036854775808;9223372036854775806]. Extra info goes here.*

*LongOutsideTest.testComparableOutsideFailComparableMin: Long 'valueA'(-9223372036854775808) is outside Long range [-9223372036854775807;9223372036854775807].*

*LongOutsideTest.testLongOutsideFailMinusZeroVsZero: Long 'valueA'(1) is outside Long range [0;0]. Extra info goes here.*

*LongOutsideTest.testComparableOutsideFailNoMessage: Long 'valueA'(121) is outside Long range [122;123].*