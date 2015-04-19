[LongInsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/longs/LongInsideTest.java):


	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailNoMessage() {
		long valueA = 123;
		long valueMin = 122;
		long valueMax = 124;
		try
		{
			if(checker.isLongInside(this, valueA, valueMin, valueMax))
			{
				failer.failLongInside(this, "valueA");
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
		long valueA = 123;
		long valueMin = 124;
		long valueMax = 122;
		try
		{
			if(checker.isLongInside(this, valueA, valueMin, valueMax))
			{
				failer.failLongInside(this, "valueA", "Extra info goes here");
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
		long valueA = 1241;
		long valueMin = 123;
		long valueMax = 124;
		if(checker.isLongInside(this, valueA, valueMin, valueMax))
		{
			failer.failLongInside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailComparableMin() {
		long valueA = Long.MIN_VALUE;
		long valueMin = valueA;
		long valueMax = valueA;
		try
		{
			if(checker.isLongInside(this, valueA, valueMin, valueMax))
			{
				failer.failLongInside(this, "valueA");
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
		long valueA = Long.MAX_VALUE;
		long valueMin = valueA;
		long valueMax = valueA;
		try
		{
			if(checker.isLongInside(this, valueA, valueMin, valueMax))
			{
				failer.failLongInside(this, "valueA", "Extra info goes here");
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
	public void testLongInsideFailMinusZeroVsZero() {
		long valueA = -0;
		long valueMin = 0;
		long valueMax = 0;
		try
		{
			if(checker.isLongInside(this, valueA, valueMin, valueMax))
			{
				failer.failLongInside(this, "valueA", "Extra info goes here");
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

*LongInsideTest.testComparableInsideFailNoMessage: Long 'valueA'(123) is inside Long range [122;124].*

*LongInsideTest.testComparableInsideFailComparableMax: Long 'valueA'(9223372036854775807) is inside Long range [9223372036854775807;9223372036854775807]. Extra info goes here.*

*LongInsideTest.testComparableInsideFailComparableMin: Long 'valueA'(-9223372036854775808) is inside Long range [-9223372036854775808;-9223372036854775808].*

*LongInsideTest.testLongInsideFailMinusZeroVsZero: Long 'valueA'(0) is inside Long range [0;0]. Extra info goes here.*

*LongInsideTest.testComparableInsideFailMessage: Long 'valueA'(123) is inside Long range [124;122]. Extra info goes here.*