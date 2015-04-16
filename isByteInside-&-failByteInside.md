[ByteInsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/bytes/ByteInsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailNoMessage() {
		byte valueA = 123;
		byte valueMin = 122;
		byte valueMax = 124;
		try
		{
			if(checker.isByteInside(this, valueA, valueMin, valueMax))
			{
				failer.failByteInside(this, "valueA");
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
		byte valueA = 123;
		byte valueMin = 124;
		byte valueMax = 122;
		try
		{
			if(checker.isByteInside(this, valueA, valueMin, valueMax))
			{
				failer.failByteInside(this, "valueA", "Extra info goes here");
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
		byte valueA = 125;
		byte valueMin = 123;
		byte valueMax = 124;
		if(checker.isByteInside(this, valueA, valueMin, valueMax))
		{
			failer.failByteInside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailComparableMin() {
		byte valueA = Byte.MIN_VALUE;
		byte valueMin = valueA;
		byte valueMax = valueA;
		try
		{
			if(checker.isByteInside(this, valueA, valueMin, valueMax))
			{
				failer.failByteInside(this, "valueA");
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
		byte valueA = Byte.MAX_VALUE;
		byte valueMin = valueA;
		byte valueMax = valueA;
		try
		{
			if(checker.isByteInside(this, valueA, valueMin, valueMax))
			{
				failer.failByteInside(this, "valueA", "Extra info goes here");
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
	public void testByteInsideFailMinusZeroVsZero() {
		byte valueA = -0;
		byte valueMin = 0;
		byte valueMax = 0;
		try
		{
			if(checker.isByteInside(this, valueA, valueMin, valueMax))
			{
				failer.failByteInside(this, "valueA", "Extra info goes here");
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

*ByteInsideTest.testComparableInsideFailNoMessage: Byte 'valueA'(123) is inside Byte range [122;124].*

*ByteInsideTest.testComparableInsideFailComparableMax: Byte 'valueA'(127) is inside Byte range [127;127]. Extra info goes here.*

*ByteInsideTest.testComparableInsideFailComparableMin: Byte 'valueA'(-128) is inside Byte range [-128;-128].*

*ByteInsideTest.testByteInsideFailMinusZeroVsZero: Byte 'valueA'(0) is inside Byte range [0;0]. Extra info goes here.*

*ByteInsideTest.testComparableInsideFailMessage: Byte 'valueA'(123) is inside Byte range [124;122]. Extra info goes here.*
